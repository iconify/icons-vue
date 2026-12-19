<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qp6yw_2zs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qp6yw_2zs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-up-broken" /></template>
