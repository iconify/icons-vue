<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z9_751dzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z9_751dzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:picture-in-picture-exit" /></template>
