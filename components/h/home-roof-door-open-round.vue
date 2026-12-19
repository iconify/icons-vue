<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xc6ic5r5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xc6ic5r5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-door-open-round" /></template>
