<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zf-9hyvlr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zf-9hyvlr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:box-2-essetional-broken" /></template>
