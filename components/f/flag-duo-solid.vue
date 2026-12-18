<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ow4i7ub4e.css';
import '../../css/c/cjut2_b3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ow4i7ub4e"/><path class="cjut2_b3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:flag-duo-solid" /></template>
