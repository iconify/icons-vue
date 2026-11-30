<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/v/vkcejnk1j.css';
import '../../css/o/omi4i4cer.css';
import '../../css/f/f3sjsac1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vkcejnk1j"/><path class="omi4i4cer"/><path class="f3sjsac1e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:file-text-sparkles-duotone" /></template>
