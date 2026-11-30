<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/phv1_m8oj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="phv1_m8oj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codecademy-logo" /></template>
