<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3rjcccxv.css';
import '../../css/k/kd42674nu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3rjcccxv"/><path class="kd42674nu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-two-contrast" /></template>
