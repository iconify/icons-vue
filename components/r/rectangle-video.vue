<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zm0rfhbrc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zm0rfhbrc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-video" /></template>
