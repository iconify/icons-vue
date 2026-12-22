<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mscisxwkl.css';
import '../../css/p/peae63yqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="mscisxwkl"/><path class="peae63yqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:folder-clock-filled" /></template>
