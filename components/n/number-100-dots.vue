<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/quk7shb_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="quk7shb_e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:number-100-dots" /></template>
