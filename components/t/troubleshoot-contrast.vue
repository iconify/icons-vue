<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sjzkb6bmb.css';
import '../../css/p/pvamp1boo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="sjzkb6bmb"/><path class="pvamp1boo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:troubleshoot-contrast" /></template>
