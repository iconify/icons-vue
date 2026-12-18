<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-z_oe9ml.css';
import '../../css/z/z_6rxid7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-z_oe9ml"/><path class="z_6rxid7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:toggle-on-duo-stroke" /></template>
