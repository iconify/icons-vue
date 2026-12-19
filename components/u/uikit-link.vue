<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mdyj8gb2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mdyj8gb2d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-link" /></template>
