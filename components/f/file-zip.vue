<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mv8tscb_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mv8tscb_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-zip" /></template>
