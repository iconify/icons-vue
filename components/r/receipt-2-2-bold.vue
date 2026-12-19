<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/btgptne4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="btgptne4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-2-2-bold" /></template>
