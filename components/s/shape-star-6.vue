<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/suwkc3bez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="suwkc3bez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star-6" /></template>
