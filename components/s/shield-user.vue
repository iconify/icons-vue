<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh5f03bvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh5f03bvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-user" /></template>
