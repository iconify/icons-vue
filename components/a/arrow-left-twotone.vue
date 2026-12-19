<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t5py11b2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t5py11b2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-twotone" /></template>
