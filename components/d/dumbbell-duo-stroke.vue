<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3fbq-eyl.css';
import '../../css/o/osf1ekb9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f3fbq-eyl"/><path class="osf1ekb9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:dumbbell-duo-stroke" /></template>
