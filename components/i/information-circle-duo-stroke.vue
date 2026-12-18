<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzd4ezirw.css';
import '../../css/x/xx51mfhpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzd4ezirw"/><path class="xx51mfhpq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:information-circle-duo-stroke" /></template>
