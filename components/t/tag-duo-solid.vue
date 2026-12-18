<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4odi06gn.css';
import '../../css/h/h4_y1qbfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4odi06gn"/><path class="h4_y1qbfp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tag-duo-solid" /></template>
