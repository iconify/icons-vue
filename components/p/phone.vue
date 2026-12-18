<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o0_e521ql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o0_e521ql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:phone" /></template>
