<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqzv37bpt.css';
import '../../css/u/uyjnhbb5a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqzv37bpt"/><path class="uyjnhbb5a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ufo-contrast" /></template>
