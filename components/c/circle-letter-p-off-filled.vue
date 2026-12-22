<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-vzrc49l.css';
import '../../css/k/kl_pzibwv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-vzrc49l"/><path clip-rule="evenodd" class="kl_pzibwv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:circle-letter-p-off-filled" /></template>
