<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ah_zb15cy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ah_zb15cy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-bracket-right" /></template>
