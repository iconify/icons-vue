<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tnl2s2cnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tnl2s2cnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:angle-descendant" /></template>
