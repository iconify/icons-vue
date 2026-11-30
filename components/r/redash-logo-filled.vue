<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yoais8b5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yoais8b5q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:redash-logo-filled" /></template>
