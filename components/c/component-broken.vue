<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lmlb8-bmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lmlb8-bmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:component-broken" /></template>
