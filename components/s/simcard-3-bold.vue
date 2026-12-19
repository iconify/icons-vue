<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_8dsccro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_8dsccro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:simcard-3-bold" /></template>
