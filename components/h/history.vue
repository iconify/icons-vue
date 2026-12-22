<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/o/o6fo5ybeb.css';
import '../../css/e/ebtmpcqek.css';
import '../../css/o/ofhk9ybme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="o6fo5ybeb"/><path class="ebtmpcqek"/><path class="ofhk9ybme"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:history" /></template>
