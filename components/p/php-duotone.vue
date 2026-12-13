<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ywul_b1ub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary ywul_b1ub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:php-duotone" /></template>
