<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qls6xkbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qls6xkbis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-symlink" /></template>
