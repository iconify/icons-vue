<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h0ay_kr-z.css';
import '../../css/o/oy4xfud3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h0ay_kr-z"/><path class="oy4xfud3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-up-solid" /></template>
