<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/edryd_esq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="edryd_esq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:door-closed-package" /></template>
