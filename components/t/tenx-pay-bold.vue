<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kr5cu0fqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kr5cu0fqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tenx-pay-bold" /></template>
