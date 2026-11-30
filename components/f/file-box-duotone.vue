<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b9n7egd0q.css';
import '../../css/l/lp7jj5bqv.css';
import '../../css/s/spsi1nb4p.css';
import '../../css/s/sg2s7dafu.css';
import '../../css/g/ghtd2xmim.css';
import '../../css/v/vv1_nsbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b9n7egd0q"/><path class="lp7jj5bqv"/><path class="spsi1nb4p"/><path class="sg2s7dafu"/><path class="ghtd2xmim"/><path class="lp7jj5bqv"/><path class="vv1_nsbpd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-box-duotone" /></template>
