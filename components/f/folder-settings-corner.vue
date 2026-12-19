<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvps6-1cu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nvps6-1cu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-settings-corner" /></template>
