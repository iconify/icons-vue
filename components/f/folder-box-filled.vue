<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lv2v9yoxf.css';
import '../../css/a/aerxhgbpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="lv2v9yoxf"/><path class="aerxhgbpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:folder-box-filled" /></template>
