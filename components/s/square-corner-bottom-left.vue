<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1t82hbwd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1t82hbwd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-corner-bottom-left" /></template>
