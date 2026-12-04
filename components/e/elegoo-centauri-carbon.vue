<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a7rhmebge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a7rhmebge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-centauri-carbon" /></template>
