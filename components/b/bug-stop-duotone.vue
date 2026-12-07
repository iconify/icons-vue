<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/o/on5zrxi7y.css';
import '../../css/e/ecoomzblp.css';
import '../../css/h/h2g27lb-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="on5zrxi7y"/><path class="ecoomzblp"/><path class="h2g27lb-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bug-stop-duotone" /></template>
