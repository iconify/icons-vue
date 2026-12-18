<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q2y56ccql.css';
import '../../css/s/sdr5a9bse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2y56ccql"/><path class="sdr5a9bse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-duo-stroke" /></template>
