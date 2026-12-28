<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zkw_y58ro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="zkw_y58ro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:telegraf" /></template>
