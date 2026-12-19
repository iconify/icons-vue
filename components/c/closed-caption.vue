<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gftqivbhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gftqivbhw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:closed-caption" /></template>
