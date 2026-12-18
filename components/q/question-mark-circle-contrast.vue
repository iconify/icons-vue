<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v7ktr6l0a.css';
import '../../css/g/gxd6b85lp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v7ktr6l0a"/><path class="gxd6b85lp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:question-mark-circle-contrast" /></template>
