<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w4t6kpb7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w4t6kpb7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-centauri-2-combo" /></template>
