<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ouhfzdbqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ouhfzdbqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:snapmaker-u1-top-cover" /></template>
