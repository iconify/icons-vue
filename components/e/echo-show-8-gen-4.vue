<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o24pysb0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o24pysb0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:echo-show-8-gen-4" /></template>
