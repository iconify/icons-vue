<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwo-9rhhi.css';
import '../../css/p/peugvslri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwo-9rhhi"/><path class="peugvslri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:currency-sign-dollar-duo-stroke" /></template>
