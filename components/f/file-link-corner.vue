<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3hv_obhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3hv_obhg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-link-corner" /></template>
