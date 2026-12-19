<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ubl_dqb1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubl_dqb1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:return-policy" /></template>
