<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzd4ezirw.css';
import '../../css/f/f_1pk00tt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzd4ezirw"/><path class="f_1pk00tt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:question-mark-circle-duo-stroke" /></template>
