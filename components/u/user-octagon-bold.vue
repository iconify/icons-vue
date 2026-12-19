<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q2tbuqbjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2tbuqbjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-octagon-bold" /></template>
