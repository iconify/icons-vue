<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cpemz3bcy.css';
import '../../css/t/t8eu_i5ja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="cpemz3bcy"/><path class="t8eu_i5ja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:globus" /></template>
