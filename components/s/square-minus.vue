<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvsnc96cy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nvsnc96cy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-minus" /></template>
