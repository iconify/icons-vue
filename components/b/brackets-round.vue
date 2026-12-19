<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo6ha43wc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lo6ha43wc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-round" /></template>
