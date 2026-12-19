<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zfnpgxbmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zfnpgxbmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-big-ai" /></template>
