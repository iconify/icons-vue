<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ha-re6oxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ha-re6oxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:angular-solid" /></template>
