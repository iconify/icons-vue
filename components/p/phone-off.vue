<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vavl2-bkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vavl2-bkp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-off" /></template>
