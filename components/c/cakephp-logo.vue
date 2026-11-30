<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qt-7ffxgr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qt-7ffxgr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cakephp-logo" /></template>
