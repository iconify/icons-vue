<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzl4oqbra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzl4oqbra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-corner-top-right" /></template>
