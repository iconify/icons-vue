<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sagz813js.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sagz813js"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-up-down" /></template>
