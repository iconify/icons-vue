<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vp56purre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vp56purre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clock-refresh" /></template>
