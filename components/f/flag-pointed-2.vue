<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/taiewew_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="taiewew_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-pointed-2" /></template>
