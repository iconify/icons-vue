<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6r90gbms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6r90gbms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:echo-gen-2" /></template>
