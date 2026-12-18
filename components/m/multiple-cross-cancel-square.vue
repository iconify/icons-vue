<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkp5_tm2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dkp5_tm2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-square" /></template>
