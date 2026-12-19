<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jka419bqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jka419bqu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-health-plus-s" /></template>
