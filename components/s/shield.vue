<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mg7k9r0to.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mg7k9r0to"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:shield" /></template>
