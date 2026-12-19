<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tdadc_p3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tdadc_p3m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-3" /></template>
