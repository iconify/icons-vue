<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uefe--bkg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uefe--bkg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-join-bevel" /></template>
