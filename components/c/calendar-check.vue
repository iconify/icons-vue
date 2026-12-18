<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hrpwsyatn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hrpwsyatn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-check" /></template>
