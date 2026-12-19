<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gs1_m1bez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gs1_m1bez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:security-resource-pool" /></template>
