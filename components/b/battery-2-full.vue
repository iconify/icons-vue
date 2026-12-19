<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_cav6b_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a_cav6b_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-full" /></template>
