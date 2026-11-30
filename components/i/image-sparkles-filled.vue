<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zduarrb-n.css';
import '../../css/i/ieo7dwo4b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zduarrb-n"/><path class="ieo7dwo4b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:image-sparkles-filled" /></template>
