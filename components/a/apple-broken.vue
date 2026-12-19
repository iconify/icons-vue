<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obv63ybgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obv63ybgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:apple-broken" /></template>
