<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eyb6r79cy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eyb6r79cy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-2" /></template>
