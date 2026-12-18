<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzd4ezirw.css';
import '../../css/i/iubxm5btv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzd4ezirw"/><path class="iubxm5btv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:token-duo-stroke" /></template>
