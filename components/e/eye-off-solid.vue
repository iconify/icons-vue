<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rr_s9zbpz.css';
import '../../css/d/d1w_m5bmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rr_s9zbpz"/><path class="d1w_m5bmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-off-solid" /></template>
