<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbccu20_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbccu20_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:phone-record-solid" /></template>
