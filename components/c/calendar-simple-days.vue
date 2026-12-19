<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_5o1whkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v_5o1whkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-simple-days" /></template>
