<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1-wxrb2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1-wxrb2z wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avatar-frog-solid" /></template>
