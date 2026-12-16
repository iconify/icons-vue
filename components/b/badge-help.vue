<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/s/s3yq-ubrp.css';
import '../../css/r/rpwwxfece.css';
import '../../css/v/vanulsagg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="s3yq-ubrp"/><path class="rpwwxfece"/><path class="vanulsagg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:badge-help" /></template>
