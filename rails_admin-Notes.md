# USING ATTACHMENTS

For the attachemnts is used paperclip, if you want to have a good starting point to make rails_admin understand an attachment field, you have to define a model like that (the field is called asset):

```ruby
class Foo < ActiveRecord::Base
  # ASSET
  has_attached_file :asset, styles: { thumb: "100x100#",small: "150x150>", medium: "200x200" }
  validates_attachment_content_type :asset, content_type: /\Aimage\/.*\Z/
  # add a delete_<asset_name> method:
  attr_accessor :delete_asset
  before_validation { self.asset.clear if self.delete_asset == '1' }
end
```

And the migration:

```ruby
class AddAttachmentAssetToBullettinBoards < ActiveRecord::Migration
  def self.up
    change_table :bullettin_boards do |t|
      t.attachment :asset
    end
  end

  def self.down
    remove_attachment :bullettin_boards, :asset
  end
end
```

No other things are needed in rails_admin configuration, it's all automagically recognized.