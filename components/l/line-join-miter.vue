<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x1ql5dbaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x1ql5dbaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-join-miter" /></template>
