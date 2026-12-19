<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jd5ankb-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jd5ankb-r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle" /></template>
