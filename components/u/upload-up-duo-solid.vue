<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oqwyklzwa.css';
import '../../css/h/h0ay_kr-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oqwyklzwa"/><path class="h0ay_kr-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-up-duo-solid" /></template>
