<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cbx7racib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cbx7racib"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-centauri-2" /></template>
