<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zctkgpbnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zctkgpbnf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:simcard-bold" /></template>
