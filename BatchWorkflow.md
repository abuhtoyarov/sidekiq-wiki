Complex Job Workflows with Batches
---------------------------

Whenever you use an asynchronous system, workflow becomes much harder
to control.  It's easy to create a lot of work in parallel, to fire and
forget 100 jobs but managing parallel jobs in more complex workflow can quickly become a hard problem.
Let's consider an example.

You want to upload 10 product images to S3 and only mark the product as visible to customers 
once the images are available on S3.  We don't want the customer to see
broken images, right?  Conceptually that's simple: upload them one at a time.

```ruby
class ProductImageUploader
  def upload(product, image_ids)
    image_ids.each do |image_id|
      s3_upload(data_for_image(image_id))
    end
    product.mark_visible!
  end
end
```

The problem is that it's **slow** because we're performing the work
one...image...at...a...time.  Sidekiq allows you to **fan out** work very easily, to turn serial execution
into parallel.  Instead of processing 10 images in a loop, you create a
job for each image and have your Sidekiq workers process them in parallel.
The resulting upload process will finish much quicker.

``ruby
class ProductImageUploader
  include Sidekiq::Worker

  def perform(image_id)
    s3_upload(data_for_image(image_id))
  end

  def upload(product, image_ids)
    image_ids.each do |image_id|
      class.perform_async(image_id)
    end
    # Can't do this here!
    #product.mark_visible!
  end
end
```

That speed comes at a price though: we've lost the ability to mark the product as visible!
Because the image upload happens asynchronously, we don't know when all
of the images have finished uploading.  We'd like to register a callback
to be executed when all of the jobs have completed.

That's **fan in** in workflow terms.  It's not too hard to do when all of your work is in one process or on one machine but it becomes much more complex since Sidekiq is designed to run across many machines.  Sidekiq Pro allows you to fan in very easily because it introduces the notion of a Batch of jobs with callbacks that fire when all jobs in that Batch are finished.

```ruby
class ImageUploader
  include Sidekiq::Worker

  def perform(image_id)
    s3_upload(data_for_image(image_id))
  end

  def on_success(status, options)
    product = Product.find(options['pid'])
    product.mark_visible!
  end

  def upload(product, image_ids)
    batch = Sidekiq::Batch.new
    batch.on(:success, class, 'pid' => product.id)
    batch.jobs do
      ids.each do |image_id|
        class.perform_async(image_id)
      end
    end
  end
end
```

The on_success callback is called once the last image upload job executes
successfully.  Now we have the best of both worlds: the speed of
parallel execution with no broken images for your users!

Remember: Sidekiq allows you to go from serial to parallel.  Sidekiq Pro
allows you to go from serial to parallel and back to serial.  Easy.
