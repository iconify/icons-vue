<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ugfgvy5cy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ugfgvy5cy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-warning" /></template>
