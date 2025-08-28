# task_manager.rb

class Task
  attr_accessor :title, :done

  def initialize(title)
    @title = title
    @done = false
  end

  def mark_done
    @done = true
  end

  def to_s
    status = @done ? "[✓]" : "[ ]"
    "#{status} #{@title}"
  end
end

class TaskManager
  def initialize
    @tasks = []
  end

  def add_task(title)
    @tasks << Task.new(title)
  end

  def list_tasks
    if @tasks.empty?
      puts "No tasks yet!"
    else
      @tasks.each_with_index do |task, i|
        puts "#{i + 1}. #{task}"
      end
    end
  end

  def mark_done(index)
    if valid_index?(index)
      @tasks[index].mark_done
      puts "Task marked as done!"
    else
      puts "Invalid task number."
    end
  end

  def delete_task(index)
    if valid_index?(index)
      removed = @tasks.delete_at(index)
      puts "Deleted: #{removed.title}"
    else
      puts "Invalid task number."
    end
  end

  private

  def valid_index?(index)
    index >= 0 && index < @tasks.size
  end
end

# CLI app
manager = TaskManager.new

loop do
  puts "\nTask Manager"
  puts "1. Add task"
  puts "2. List tasks"
  puts "3. Mark task as done"
  puts "4. Delete task"
  puts "5. Exit"
  print "Choose an option: "

  choice = gets.chomp.to_i

  case choice
  when 1
    print "Enter task title: "
    title = gets.chomp
    manager.add_task(title)
    puts "Task added!"
  when 2
    manager.list_tasks
  when 3
    print "Enter task number to mark as done: "
    index = gets.chomp.to_i - 1
    manager.mark_done(index)
  when 4
    print "Enter task number to delete: "
    index = gets.chomp.to_i - 1
    manager.delete_task(index)
  when 5
    puts "Goodbye!"
    break
  else
    puts "Invalid choice. Try again."
  end
end
