<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/omj_3cb7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="omj_3cb7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:lasso" /></template>
