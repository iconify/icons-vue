<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcpu58wnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcpu58wnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-double-down" /></template>
