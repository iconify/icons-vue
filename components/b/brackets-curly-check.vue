<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vflgepzvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vflgepzvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-check" /></template>
