<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jm5kzbchf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jm5kzbchf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:delivery-office" /></template>
