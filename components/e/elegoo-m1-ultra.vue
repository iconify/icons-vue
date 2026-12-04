<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l3mgerb_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l3mgerb_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-m1-ultra" /></template>
