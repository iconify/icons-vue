<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qd760pbyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qd760pbyw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-cap-butt" /></template>
