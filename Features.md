# Fallen Sword Helper Features Guide

This comprehensive guide covers all features and enhancements that FSH adds to the Fallen Sword gaming experience.

## Purpose

Fallen Sword Helper is a modern browser userscript designed to enhance your Fallen Sword gameplay by:
- **Removing repetitive tasks** through automation and shortcuts
- **Presenting information at a glance** with enhanced UI and data visualization  
- **Enhancing social aspects** with improved guild management and communication tools
- **Creating shortcuts** to common actions and workflows

*Disclaimer: Hunted Cow Games bears no liability for FSH usage. Use at your own risk.*

## Quick Feature Overview

### 🎮 **Game Enhancement**
- Modern modal system for better UI interactions
- Real-time data tracking and analytics
- Advanced inventory and equipment management
- Comprehensive combat logging and analysis

### 🏰 **Guild Management**
- Enhanced member activity tracking with visual indicators
- Advanced inventory management with filtering and search
- Basic conflict display with active conflicts and scores
- Improved chat with highlighting and larger text areas

### ⚔️ **Combat & World**
- Champion combat with Alt+Shift+1-8 highlighting
- Combat evaluation and creature information on hover
- Special creature highlighting (Champions, Elites, Super Elites)
- Hunting mode with optimized performance

### 📊 **Data & Analytics**
- Interactive Svelte-based components for data visualization
- Import/export functionality for guild and personal data
- Advanced filtering and sorting across all data tables
- Real-time updates without page refresh

## Installation

See the [Installation Guide](Installation.md) for detailed setup instructions.

---

# Detailed Features by Game Area

## 🏠 **Home Page Enhancements**
- **Guild Information Widgets**: Enhanced guild member lists with activity status
- **Online Allies Display**: Real-time friend/ally status with customizable refresh rates
- **Temple Alert System**: Automatic reminders for daily temple prayers
- **Quick Navigation**: Streamlined access to commonly used features
- **FS Box Integration**: Enhanced message display and logging

## 👤 **Character Profile**

### **Bio System**
- **Smart Buff Tags**: Use `{cmd}` for buff buttons and `~BUFFNAME~` for buff costs
- **Bio Compression**: Automatic compression of long bios with expand links
- **Rendering Controls**: Toggle FSH tag rendering for self and other players

### **Inventory Management** 
- **Quick Actions**: Fast Wear/Drink/Extract buttons for backpack items
- **Stat Totals**: Hover tooltips showing combat stat totals
- **Bulk Operations**: Select multiple items for batch operations
- **Advanced Search**: Filter items by type, level, enhancement, and more

### **Component System**
- **Interactive Management**: Svelte-based component interface
- **Quick Delete**: Batch deletion with safety confirmations  
- **Smart Extraction**: Automated component extraction workflows
- **Count Display**: Real-time component counts and values

## 📋 **FSH-Added Notepad Features**

### **Inventory Manager**
- **Advanced Filtering**: Sort by stats, level, type, enhancement, and sets
- **Set Piece Tracking**: Click "(set)" links to filter by set, "Sets Only" checkbox
- **Export Functionality**: CSV/JSON export for external analysis
- **Item Actions**: Wear, drop, send, store, and recall items directly from the table

### **Guild Tracker**
- **Member Activity Data**: Track member stats over time (level, stamina, VL, GXP)
- **Data Import/Export**: Backup and share guild data
- **Tabular Display**: Grid view of member statistics with member selection
- **Historical Tracking**: Store and view member data changes over time

### **Combat Logs** 
- **Basic Storage**: Stores combat data in JSON format
- **Simple Export**: Select and copy raw combat log data
- **Clear Function**: Clear stored combat logs when needed

### **Recipe Manager**
- **Inventory Integration**: Shows available components for each recipe (X/Y format)
- **Visual Recipe Browser**: Grid layout with recipe images and requirements
- **Completion Tracking**: Visual indicators showing craftable items based on available materials

## 🌍 **World Map & Hunting**

### **Combat Enhancements**
- **Champion Attacks**: Alt+Shift+1-8 to attack champion creatures with visual highlighting
- **Imp Monitor**: Displays remaining shield imps with recast button
- **Do Not Kill List**: Specify creatures to avoid in automated actions

### **Creature Enhancement**
- **Special Coloring**: Champions (Green), Elites (Yellow), Super Elites (Red)
- **Information Tooltips**: Hover over creatures for detailed stats and abilities
- **Combat Evaluation**: Real-time assessment of battle outcomes
- **Missing Buff Alerts**: Notifications when you haven't activated required hunting buffs

### **Navigation Tools**
- **Page Navigation**: < and > keys to move between pages
- **Footprint Tracking**: Customizable footprint colors and reset options
- **Teleport Cooldown**: Shows countdown timer until next teleport is available

### **Hunting Mode**
- **Performance Optimization**: Reduced visual elements for faster gameplay
- **Buff Monitoring**: Track custom hunting buff sets (Default, PvP, SES)
- **Quest Integration**: Display tracked quest progress on world screen
- **Gold Transfer**: Quick send gold feature for PvP situations

## 🏛️ **Guild Management**

### **Member Management**
- **Activity Status**: Visual indicators (Green=Active, Yellow=Semi-active, Purple=Inactive)
- **Enhanced Profiles**: Quick access to member stats and last activity
- **Rank Controls**: AJAX-powered rank management without page refresh
- **Conflict Intelligence**: Detailed GvG conflict tracking and analysis

### **Guild Inventory System**
- **Comprehensive Filtering**: Search by level, type, enhancement, location
- **Tagging System**: Organize items with custom tags and categories
- **Item Management**: Store and recall items with AJAX functionality
- **Export Tools**: Generate inventory reports for external analysis

### **Communication Tools**
- **Enhanced Chat**: Larger text input areas and improved formatting
- **Message Highlighting**: New messages highlighted, old messages dimmed
- **Buff Integration**: Direct buff links from chat messages
- **Log Filtering**: Filter guild log by message type and timeframe

## ⚔️ **Combat & Arena**

### **Arena Enhancements**
- **Smart Filtering**: Hide completed matches and unwanted equipment levels
- **Auto-Sorting**: Remembers your preferred sorting preferences
- **Join Interface**: Svelte-based arena joining with equipment grid
- **Statistics**: Active arena counters and participation tracking

### **PvP Tools**
- **Target Highlighting**: Highlight valid PvP/GvG targets by level range in guild pages
- **Bounty Lists**: Display active bounties and wanted players on world screen
- **Bounty Management**: Track and refresh bounty information automatically

## 🏪 **Auction House & Trading**

### **Advanced Search**
- **Custom Quick Search**: Configurable search templates for common items
- **Bulk Operations**: Mass selling with template-based automation
- **Bid Automation**: Auto-fill minimum bid amounts
- **ST Integration**: Automatic Secure Trade creation checking

### **Trading Tools**  
- **Item Selection**: Quick select groups of items by folder or type
- **Secure Trade**: Enhanced interface with item organization
- **Send to Player**: Streamlined item transfer with safety checks
- **Marketplace**: Enhanced FSP/Gold trading with cost calculations

## ⚙️ **Settings & Configuration**

### **Comprehensive Preferences**
- **Organized Settings**: Well-structured settings interface with categories
- **Feature Toggles**: Granular control over individual enhancements  
- **Visual Customization**: Colors, layouts, and display options
- **Performance Tuning**: Optimize for speed vs. features balance

### **Data Management**
- **Settings Export/Import**: Copy/paste settings as JSON for backup and sharing
- **Local Storage**: Browser-based storage for settings and data
- **Guild Data Export**: Export guild tracker and inventory data
- **Combat Log Export**: Export combat logs for external analysis

---

# Getting Started

## First-Time Setup
1. **Install FSH** following the [Installation Guide](Installation.md)
2. **Visit Preferences** (Character > Preferences, scroll to bottom)
3. **Enable desired features** - start with General and World preferences
4. **Configure guild settings** if you're in a guild
5. **Explore notepad features** for advanced data management

## ⌨️ Complete Keyboard Shortcuts Reference

### **Navigation & Common Actions**
| Key | Action | Description |
|-----|--------|-------------|
| `0` | Return to World | Go back to world map from any page |
| `<` | Previous Page | Navigate to previous page (where applicable) |
| `>` | Next Page | Navigate to next page (where applicable) |
| `b` | Backpack | Open your backpack |
| `g` | Guild | Go to guild page |
| `p` | Profile | Go to your profile |
| `r` | Repair | Repair all items |
| `v` | Fast Wear Manager | Open quick wear interface |
| `y` | Send Gold | Quick send gold (must be enabled in settings) |

### **Group & Social Actions**
| Key | Action | Description |
|-----|--------|-------------|
| `G` | Create Group | Create a new group (Shift+G) |
| `j` | Join All Groups | Join all available groups |
| `L` or `l` | Log Page | Go to log page |

### **Combat Set Changes**
| Key Combination | Action | Description |
|-----------------|--------|-------------|
| `Shift + 1-9` | Combat Sets | Switch to combat set 1-9 |

### **World Map - Combat**
| Key Combination | Action | Description |
|-----------------|--------|-------------|
| `Alt + Shift + 1-8` | Champion Attack | Attack champion creature 1-8 (highlights champions) |
| `1-8` | Quick Attack | *(Legacy)* Attack normal monsters 1-8 (old map only) |

### **Chat & Messaging**
| Key | Context | Action |
|-----|---------|--------|
| `Enter` | Chat/Message | Send message |
| `Shift + Enter` | Chat/Message | New line (instead of sending) |

### **Important Notes**
- **Keyboard shortcuts only work when not typing in input fields**
- **Combat set shortcuts use Shift + number keys**
- **Champion attacks require holding Alt+Shift, then pressing 1-8**
- **Page navigation (< >) works in paginated areas like auction house, logs**
- **Some features may need to be enabled in FSH settings first**

## Additional Tips
- **Hover over items** for enhanced stat information and tooltips
- **Check FSH settings regularly** for new features and customization options
- **Use the Helper Menu** (if enabled) for quick access to FSH tools

## Getting Help
- **GitHub Issues**: [Report bugs or request features](https://github.com/fallenswordhelper/fallenswordhelper/issues)
- **Community Forums**: Active discussion in Fallen Sword community forums
- **Developer Documentation**: See [DeveloperInfo](DeveloperInfo.md) for contributing

---

*FSH continues to evolve with regular updates and new features. This guide reflects the current major capabilities - check settings for the latest additions!*