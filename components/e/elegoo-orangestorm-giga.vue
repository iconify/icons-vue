<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yil27ibey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yil27ibey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-orangestorm-giga" /></template>
