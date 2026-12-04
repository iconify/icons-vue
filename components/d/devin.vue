<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uz_weo_mi.css';
import '../../css/g/g77kxxbbp.css';
import '../../css/x/xwe2ldb4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uz_weo_mi"/><path class="g77kxxbbp"/><path class="xwe2ldb4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:devin" /></template>
