<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b1pxoxbbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b1pxoxbbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-arrow-up-center-corner" /></template>
