<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/juf4x5l-c.css';
import '../../css/o/om9q-0iid.css';
import '../../css/q/qg30-0bpg.css';
import '../../css/t/tk3r1ikjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="juf4x5l-c"/><path class="om9q-0iid"/><path class="qg30-0bpg"/><path class="tk3r1ikjd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scooter-duotone" /></template>
