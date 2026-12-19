<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s5617ow8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s5617ow8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-stretch" /></template>
