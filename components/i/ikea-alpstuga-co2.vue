<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kdc8fppqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kdc8fppqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-alpstuga-co2" /></template>
